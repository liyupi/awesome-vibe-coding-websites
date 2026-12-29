# Scroll-Linked Text Opacity Highlighter <sup>PRO</sup>

> Scroll-linked kinetic text opacity highlighter with gradient phrase accents and tactile scrubber rail.

<a href="https://vibefather.ai/templates/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/scroll-linked-text-opacity-highlighter/c37616fb-a5a6-40cb-927e-9c2d19e577ff/webp.135eadcb16.webp" width="100%" alt="Scroll-Linked Text Opacity Highlighter — Scroll-Linked Kinetic Text Reveal Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Scroll-Linked Text Opacity Highlighter is a zero-chrome kinetic typography UI component staged on a deep obsidian backdrop with precision stark-grid hairlines. Designed for product manifestos, feature narratives, and editorial callouts on dark SaaS sites, the component progressively illuminates each word or character from muted 18% ink to crisp 100% luminous white while igniting designated emphasis phrases with a smooth dual-stop accent gradient. Opening directly at a 56% mid-reveal signature state so illuminated, transitional, and dimmed text are immediately legible at a glance, the module pairs high-craft display typography with an integrated bottom scrubber rail, direct mouse-wheel and touch-drag capture, click-to-seek word focus, keyboard stepping, and a smooth auto-glide playback loop. Three original sample passages can be switched inline via compact numeric pills, while subtle Web Audio micro-ticks provide optional tactile feedback as words cross the illumination wavefront after a user gesture. Every visual and kinetic parameter—including word versus character granularity, dim base opacity, reveal softness window, auto-glide speed, subtle luminance halo, and accent gradient presets—lives inside a compact floating Controls popover pinned to the bottom-right corner alongside a copyable TSX code drawer. All passages, emphasis tokens, and variable defaults are stored in a single content file for immediate drop-in integration across desktop and mobile viewports.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | UI Component, [SaaS](../../types/saas.md) |
| Style | [Precision Dark SaaS](../../styles/precision-dark-saas.md), [Minimal](../../styles/minimal.md), [Stark Monolith Grid](../../styles/stark-grid.md) |
| Effects | Scroll Animation, Text Animation, Micro-interactions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/scroll-linked-text-opacity-highlighter?case=c37616fb-a5a6-40cb-927e-9c2d19e577ff&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/scroll-linked-text-opacity-highlighter/c37616fb-a5a6-40cb-927e-9c2d19e577ff/shot_desktop.88ab2bb893.webp" width="100%" alt="Scroll-Linked Text Opacity Highlighter — Precision compute manifesto, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Precision compute manifesto</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/scroll-linked-text-opacity-highlighter?case=c37616fb-a5a6-40cb-927e-9c2d19e577ff&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Get the full prompt on the [template page](https://vibefather.ai/templates/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a Scroll-Linked text opacity highlighter website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add scroll-linked-text-opacity-highlighter, replace [BRAND], [PASSAGE_LABEL], [ACCENT_START] and [ACCENT_END] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Scroll-Linked Text Opacity Highlighter website template demo?
The Precision compute manifesto case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Scroll-Linked Text Opacity Highlighter website template use?
Scroll-Linked Text Opacity Highlighter is a single-page website template tailored for product launches and showcasing work, built with React and Tailwind CSS and scroll animation, text animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Scroll-Linked Text Opacity Highlighter website template free to use?
Scroll-Linked Text Opacity Highlighter is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Scroll-Linked Text Opacity Highlighter website template work on mobile?
Yes. Every Scroll-Linked Text Opacity Highlighter build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Scroll-Linked Text Opacity Highlighter on VibeFather](https://vibefather.ai/templates/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
