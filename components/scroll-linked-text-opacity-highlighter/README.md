# Scroll-Linked Text Opacity Highlighter <sup>PRO</sup>

> Scroll-linked kinetic text opacity highlighter with gradient phrase accents and tactile scrubber rail.

<a href="https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/scroll-linked-text-opacity-highlighter/c37616fb-a5a6-40cb-927e-9c2d19e577ff/webp.135eadcb16.webp" width="100%" alt="Scroll-Linked Text Opacity Highlighter — Scroll-Linked Kinetic Text Reveal Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Scroll-Linked Text Opacity Highlighter is a zero-chrome kinetic typography UI component staged on a deep obsidian backdrop with precision stark-grid hairlines. Designed for product manifestos, feature narratives, and editorial callouts on dark SaaS sites, the component progressively illuminates each word or character from muted 18% ink to crisp 100% luminous white while igniting designated emphasis phrases with a smooth dual-stop accent gradient. Opening directly at a 56% mid-reveal signature state so illuminated, transitional, and dimmed text are immediately legible at a glance, the module pairs high-craft display typography with an integrated bottom scrubber rail, direct mouse-wheel and touch-drag capture, click-to-seek word focus, keyboard stepping, and a smooth auto-glide playback loop. Three original sample passages can be switched inline via compact numeric pills, while subtle Web Audio micro-ticks provide optional tactile feedback as words cross the illumination wavefront after a user gesture. Every visual and kinetic parameter—including word versus character granularity, dim base opacity, reveal softness window, auto-glide speed, subtle luminance halo, and accent gradient presets—lives inside a compact floating Controls popover pinned to the bottom-right corner alongside a copyable TSX code drawer. All passages, emphasis tokens, and variable defaults are stored in a single content file for immediate drop-in integration across desktop and mobile viewports.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Precision Dark SaaS, Minimal, Stark Monolith Grid |
| Effects | Scroll Animation, Text Animation, Micro-interactions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/scroll-linked-text-opacity-highlighter.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?case=c37616fb-a5a6-40cb-927e-9c2d19e577ff&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/scroll-linked-text-opacity-highlighter/c37616fb-a5a6-40cb-927e-9c2d19e577ff/shot_desktop.88ab2bb893.webp" width="100%" alt="Scroll-Linked Text Opacity Highlighter — Precision compute manifesto, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Precision compute manifesto</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?case=c37616fb-a5a6-40cb-927e-9c2d19e577ff&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Product or studio name | Vektor Engine |
| `[PASSAGE_LABEL]` | Manifesto section tag | Architecture Note |
| `[ACCENT_START]` | Gradient accent start hex | #38BDF8 |
| `[ACCENT_END]` | Gradient accent end hex | #A78BFA |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A developer tools startup launching a new engine: set [BRAND] to your product, rewrite the three passages as architecture notes, and point [ACCENT_START] and [ACCENT_END] at your brand colors.
- A design studio showcasing a manifesto: replace the sample passages with your studio's principles, label the section with [PASSAGE_LABEL], and let the emphasis tokens highlight your key phrases.
- A documentation team explaining a complex feature: use the word-level granularity and slower auto-glide speed so each step of the narrative reveals at a readable pace on mobile.
- A conference or event site announcing a theme: swap the numeric passage pills for your session titles and set the gradient accents to match the event identity.

## FAQ

### How do I add the Scroll-Linked Text Opacity Highlighter to a SaaS product page I already have?
The Scroll-Linked Text Opacity Highlighter is a standalone component, so you install it with npx vibefather add scroll-linked-text-opacity-highlighter and drop it into an existing React and Tailwind CSS page. It needs no backend or external APIs. All passages, emphasis tokens and defaults live in one content file, so you can replace the three sample manifestos with your own product copy and keep the motion and layout unchanged.

### Can I change the words, gradient colors and reveal speed in the Scroll-Linked Text Opacity Highlighter?
Yes. The Scroll-Linked Text Opacity Highlighter exposes [BRAND], [PASSAGE_LABEL], [ACCENT_START] and [ACCENT_END] as variables, and the floating Controls popover lets you tune word versus character granularity, the dim base opacity, the reveal softness window, auto-glide speed, the luminance halo and accent gradient presets live. Passages and emphasis tokens are stored in one content file, so you can swap the manifesto text without touching the component itself.

### How does the scroll-linked text reveal work when someone visits the page?
The Scroll-Linked Text Opacity Highlighter opens at a 56% mid-reveal state, so illuminated, transitional and dimmed words are all visible immediately. As the visitor scrolls, each word or character moves from muted 18% ink to full white, and designated emphasis phrases ignite with the dual-stop accent gradient. Visitors can also click a word to seek, drag the bottom scrubber rail, step with the keyboard, or let the auto-glide loop run.

### Does the Scroll-Linked Text Opacity Highlighter respect reduced-motion settings and accessibility needs?
The Scroll-Linked Text Opacity Highlighter uses requestAnimationFrame for its critically damped progress interpolation and respects prefers-reduced-motion, so the auto-glide and smoothing can be toned down for visitors who ask for it. The Web Audio micro-ticks are optional and only initialize after a first user gesture, so nothing plays sound unprompted. Keyboard stepping is also built in, which keeps the reveal controllable without a mouse or touch drag.

### What is the copyable TSX code drawer in the Scroll-Linked Text Opacity Highlighter for?
The Scroll-Linked Text Opacity Highlighter ships with a copyable TSX code drawer pinned beside the Controls popover, so you can lift the component source into your own React project rather than rebuilding the effect. The drawer and the live controls sit in the same bottom-right floating wrapper, which is marked so automated thumbnail and video capture can hide the stage chrome cleanly while keeping the manifesto itself in frame.

### How do I install or reuse the Scroll-Linked Text Opacity Highlighter UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/scroll-linked-text-opacity-highlighter.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add scroll-linked-text-opacity-highlighter) and replace [BRAND], [PASSAGE_LABEL], [ACCENT_START] and [ACCENT_END] inside Claude Code, Cursor, or Codex.

### Does Scroll-Linked Text Opacity Highlighter work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Scroll-Linked Text Opacity Highlighter includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Scroll-Linked Text Opacity Highlighter component free or Pro?
You can play with the live Scroll-Linked Text Opacity Highlighter demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Scroll-Linked Text Opacity Highlighter on VibeFather](https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
