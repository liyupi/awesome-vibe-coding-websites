# Mobile Gesture Lock Pattern Pad <sup>PRO</sup>

> Zero-chrome dark futuristic 3x3 tactile gesture pattern lock with elastic SVG beam, node snap ripples, and custom enrollment.

<a href="https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-gesture-lock-pattern-pad/c1909b1f-85a6-4dbd-8b82-574f8983043f/webp.e745d8120f.webp" width="100%" alt="Mobile Gesture Lock Pattern Pad — Dark Futuristic 3x3 Pattern Unlock Pad built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Gesture Lock Pattern Pad is a standalone, zero-chrome mobile security micro-interaction engineered for hardware vaults, custody apps, privacy-first utilities, and dark futuristic touch interfaces. Centered on a pitch obsidian studio canvas (#07090E) with zero outer navigation bars, marketing headings, sidebars, page footers, or commercial smartphone bezels, the component opens in an unmistakable armed state with a precision 3x3 machined node matrix and a subtle luminous ghost guide tracing the saved unlock sequence. Dragging with mouse or touch across the nine recessed metallic sockets draws a dual-layer elastic SVG energy beam that tethers smoothly to the live pointer while automatically capturing skipped collinear midpoints and firing expanding concentric snap ripples with directional chevrons at every node. Completing the saved sequence morphs the entire beam and matrix into a radiant emerald verification shockwave with a spring-animated unlocked state and instant Relock action, whereas drawing an invalid or sub-four-node trace triggers a crimson beam flash, damped horizontal spring error shake, and live attempt decrement. Built-in Draw-to-Set mode supports two-step custom pattern enrollment and confirmation, while an animated Auto-Demo mode replays a fluid virtual gesture end to end. A single collapsed floating Controls and Code pill anchored strictly at bottom-right with data-vf-stage-chrome lets developers toggle synthesized Web Audio magnetic ticks, switch trail palettes, tune magnetic snap radius, toggle stealth mode, and copy self-contained React, Tailwind, and shadcn-compatible TSX code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dark, Futuristic, Tactile |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-gesture-lock-pattern-pad.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?case=c1909b1f-85a6-4dbd-8b82-574f8983043f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-gesture-lock-pattern-pad/c1909b1f-85a6-4dbd-8b82-574f8983043f/shot_desktop.d96fa0727f.webp" width="100%" alt="Mobile Gesture Lock Pattern Pad — Kestrel Vault pattern lock, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Kestrel Vault pattern lock</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?case=c1909b1f-85a6-4dbd-8b82-574f8983043f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional vault or security product brand | Kestrel Vault |
| `[PAD_TITLE]` | Pattern pad header title | Vault Pattern Lock |
| `[UNLOCK_LABEL]` | Verified unlock status headline | Vault Unlocked |
| `[DEFAULT_PATTERN]` | Default saved 3x3 pattern indices (0-8 hyphenated) | 0-1-4-5-8 |
| `[MAX_ATTEMPTS]` | Maximum verification attempts before temporary cooldown | 5 |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A hardware wallet maker: set [BRAND] and [PAD_TITLE] to your device name, then use Draw-to-Set so owners enroll their own unlock pattern.
- A privacy-first password or notes utility: change [UNLOCK_LABEL] to match your app's wording and set [MAX_ATTEMPTS] to your retry policy.
- A design engineer's portfolio piece: keep the Kestrel Vault defaults, switch the trail palette in the Controls pill and publish the Auto-Demo replay.
- A bank or custody app prototype: raise [MAX_ATTEMPTS], enable stealth mode for demos and rewrite the header copy for your vault brand.

## FAQ

### Can I use the Mobile Gesture Lock Pattern Pad in a client project or a commercial vault app?
Yes, but commercial and client use requires Pro. The Mobile Gesture Lock Pattern Pad is a Pro template, so its full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0.

### How do I change the saved unlock pattern and the number of attempts on the gesture pad?
The Mobile Gesture Lock Pattern Pad prompt exposes [DEFAULT_PATTERN] as a hyphenated list of 0 to 8 grid positions, 0 top-left through 8 bottom-right, defaulting to 0-1-4-5-8. Set [MAX_ATTEMPTS] to your retry budget, default 5, and [BRAND], [PAD_TITLE] and [UNLOCK_LABEL] for the header and confirmed state. Built-in Draw-to-Set mode lets a user enroll a new pattern in two steps.

### What does the gesture pad do when a drawn pattern is wrong, and what happens after too many failed attempts?
The Mobile Gesture Lock Pattern Pad fires a crimson beam flash, a damped horizontal spring error shake and a low dual-thud sound, then decrements the live attempt readout. Traces shorter than four nodes count as invalid. When attempts reach [MAX_ATTEMPTS], the pad enters a temporary cooldown. A correct trace morphs the matrix into an emerald verification shockwave and a spring-animated unlocked state with an instant Relock action.

### Does the gesture lock pad make sound, and can I turn the ticks off?
The Mobile Gesture Lock Pattern Pad synthesizes its own audio with the Web Audio API and stays muted until a user gesture enables it. Each captured node plays an ascending mechanical tick, a verified unlock plays a shimmering chord and a mismatch plays a low pulse. The collapsed Controls and Code pill at bottom-right toggles audio, switches trail palettes, tunes the magnetic snap radius and enables stealth mode.

### Is the gesture pad keyboard accessible and does it respect reduced motion settings?
The Mobile Gesture Lock Pattern Pad supports keyboard use: arrow keys plus Enter or Space, or digit keys 1 to 9, link nodes, Enter submits and Escape clears the trace. It honors prefers-reduced-motion by replacing continuous shimmer and shake animations with crisp high-contrast state transitions. The demo was built by Claude Opus 5.6 in Claude Code from the published prompt.

### How do I install or reuse the Mobile Gesture Lock Pattern Pad UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-gesture-lock-pattern-pad.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-gesture-lock-pattern-pad) and replace [BRAND], [PAD_TITLE], [UNLOCK_LABEL] and [DEFAULT_PATTERN] inside Claude Code, Cursor, or Codex.

### Does Mobile Gesture Lock Pattern Pad work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Gesture Lock Pattern Pad includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Gesture Lock Pattern Pad component free or Pro?
You can play with the live Mobile Gesture Lock Pattern Pad demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Gesture Lock Pattern Pad on VibeFather](https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
