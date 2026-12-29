# Mobile Slide-to-Unlock Action Rail

> Obsidian glass slide-to-confirm rail with spring drag physics, emerald fill, checkmark morph, and Web Audio.

<a href="https://vibefather.ai/components/mobile-slide-to-unlock-action-rail?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-slide-to-unlock-action-rail/6eed8212-ea8e-4674-89d7-a7d88d833c2d/webp.2c7c5d2f6e.webp" width="100%" alt="Mobile Slide-to-Unlock Action Rail — Tactile Obsidian Slide-to-Pay Rail Component built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-slide-to-unlock-action-rail?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone interactive UI component delivers a tactile slide-to-confirm action rail engineered for mobile checkout flows, high-stakes authorization prompts, and touch-first fintech cards. Set against a pure obsidian studio backdrop with zero distracting page chrome, the component opens directly in its signature ready state so designers and engineers can immediately feel the drag resistance, directional chevron shimmer, and progressive emerald track illumination. Built with pointer-capture gestures and a custom spring-damper return curve, the circular thumb glides smoothly under mouse, touch, or keyboard input, snapping cleanly into an authorization spinner and animated SVG checkmark once the user crosses the confirmation threshold. Subtle mechanical ticks, a threshold detent, and a soft two-note harmonic confirmation chime are synthesized in real time through the Web Audio API with zero external audio files and a dedicated mute toggle. Every piece of copy, amount formatting, and recipient metadata flows through a single content configuration so product teams can adapt the rail for instant payments, wallet transfers, or destructive-action guards in minutes. A compact floating Controls and Code pill anchored to the bottom-right corner provides live scenario presets, accent tint switches, threshold tuning, and copy-ready React and TypeScript source code while keeping the central studio canvas completely uncluttered at desktop and 390px mobile viewports.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Precision Dark SaaS, Glass, Dark |
| Effects | Micro-interactions, Drag & Physics, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-slide-to-unlock-action-rail.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-slide-to-unlock-action-rail?case=6eed8212-ea8e-4674-89d7-a7d88d833c2d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-slide-to-unlock-action-rail/6eed8212-ea8e-4674-89d7-a7d88d833c2d/shot_desktop.6f15999f62.webp" width="100%" alt="Mobile Slide-to-Unlock Action Rail — Instant checkout payment, built by GPT-6.3 Astra in Codex"></a><br>
<b>Instant checkout payment</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-slide-to-unlock-action-rail?case=6eed8212-ea8e-4674-89d7-a7d88d833c2d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional product or payment brand | Kestrel Pay |
| `[RECIPIENT]` | Payment recipient or target action | Vespera Studio |
| `[AMOUNT]` | Primary amount or value | $248.00 |
| `[ACTION_LABEL]` | Idle rail prompt label | Slide to confirm |
| `[CONFIRMED_LABEL]` | Post-confirmation status label | Payment confirmed |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-slide-to-unlock-action-rail.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-slide-to-unlock-action-rail`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A wallet app team: set [BRAND] to your product, [RECIPIENT] to the payee and [AMOUNT] to the transfer total, then keep the verifying spinner as your authorization step.
- A subscription billing flow: change [ACTION_LABEL] to Authorize renewal and [CONFIRMED_LABEL] to Plan renewed, and raise the threshold for higher-value charges.
- A destructive-action guard for a settings screen: set [RECIPIENT] to the item being deleted and [CONFIRMED_LABEL] to Deleted, keeping the spring return so accidental drags snap back.
- A design systems team: use the Controls and Code pill to test accent tints and thresholds, then copy the React source into your component library as a shared primitive.

## FAQ

### Is the Mobile Slide-to-Unlock Action Rail template free to use?
Yes. The Mobile Slide-to-Unlock Action Rail prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial work, including client projects, needs Pro, which also unlocks the full prompt and the source code of the demo. The page shows the brief, stack and variables publicly so you can judge the component before deciding.

### How do I change the payment amount, recipient and labels on the slide-to-confirm rail?
All copy sits in one content configuration, so editing [BRAND], [RECIPIENT], [AMOUNT], [ACTION_LABEL] and [CONFIRMED_LABEL] updates the whole component at once. The rail, the transaction strip, the verifying state and the confirmation message all read from those values. The template ships with Kestrel Pay, Vespera Studio, $248.00, Slide to confirm and Payment confirmed as defaults.

### How does the slide-to-confirm gesture work with touch, mouse and keyboard?
The Mobile Slide-to-Unlock Action Rail tracks the pointer across the track and fills the emerald bar as you drag. Releasing below the confirmation threshold springs the thumb back to the start, and crossing it flips the hint to Release to confirm. Keyboard users can focus the thumb and hold ArrowRight or press Enter or Space to complete the action without dragging.

### Does the slide-to-confirm rail make sound, and can I mute it?
The rail synthesizes its own audio with the Web Audio API, so there are no audio files to host: soft tick detents as you drag, a click at the threshold and a two-note chime on confirmation. A dedicated mute toggle turns the sound off, and the audio only starts after your first gesture, which browsers require.

### Can I change the confirmation threshold or the emerald accent color?
The floating Controls and Code pill in the bottom-right corner lets you switch accent tints, tune the confirmation threshold and load scenario presets, then copy the React and TypeScript source. The default threshold is 86 percent of the track. The pill stays out of the way so the centered confirmation card remains the only thing on the obsidian stage.

### How do I install or reuse the Mobile Slide-to-Unlock Action Rail UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-slide-to-unlock-action-rail.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-slide-to-unlock-action-rail) and replace [BRAND], [RECIPIENT], [AMOUNT] and [ACTION_LABEL] inside Claude Code, Cursor, or Codex.

### Does Mobile Slide-to-Unlock Action Rail work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Slide-to-Unlock Action Rail includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Slide-to-Unlock Action Rail in personal and commercial projects?
Mobile Slide-to-Unlock Action Rail's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Slide-to-Unlock Action Rail on VibeFather](https://vibefather.ai/components/mobile-slide-to-unlock-action-rail?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
