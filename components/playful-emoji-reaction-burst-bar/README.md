# Playful Emoji Reaction Burst Bar

> Spring-magnified floating reaction capsule with custom SVG badges, multi-tap combo bursts, popover picker, and Web Audio pops.

<a href="https://vibefather.ai/components/playful-emoji-reaction-burst-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/playful-emoji-reaction-burst-bar/4ea374ef-c6d5-4a23-8af1-d5bcd5f0540b/webp.ca87b708fd.webp" width="100%" alt="Playful Emoji Reaction Burst Bar — Playful Spring Emoji Reaction Bar Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/playful-emoji-reaction-burst-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A crisp Pure Studio Stage standalone reaction bar component designed for collaborative workspaces, creator feeds, documentation pages, and interactive community posts. Centered on a uniform pure white canvas with generous gallery whitespace, the floating capsule dock houses six completely original hand-crafted multi-color SVG reaction badges paired with live tabular-nums counter pills. Moving the pointer across the dock drives a silky spring magnification curve that lifts and expands hovered and neighboring badges while revealing crisp ink labels overhead. Tapping any reaction increments its rolling counter and triggers an elastic badge bounce; rapid multi-taps escalate a buoyant floating combo multiplier badge (x2, x3, x5+) and launch unclipped 60fps physics confetti sprites—stars, sparkles, rings, and mini-dots—from the exact button origin. Clicking the circular plus trigger at the right end of the dock opens a spring-animated quick reaction popover with eight extra custom SVG badges that append straight into the live bar on click. Every tap plays a cheerful user-gesture Web Audio pentatonic pop tick that rises in pitch with your combo streak, backed by a mute toggle, parameter controls, and a decoupled copyable shadcn/Tailwind React TypeScript snippet tucked inside the collapsible corner pill.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Playful, Minimal |
| Effects | Micro-interactions, Generative / Canvas, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/playful-emoji-reaction-burst-bar.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/playful-emoji-reaction-burst-bar?case=4ea374ef-c6d5-4a23-8af1-d5bcd5f0540b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/playful-emoji-reaction-burst-bar/4ea374ef-c6d5-4a23-8af1-d5bcd5f0540b/shot_desktop.2bdf6c1aff.webp" width="100%" alt="Playful Emoji Reaction Burst Bar — Looma Studio Reactions, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Looma Studio Reactions</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/playful-emoji-reaction-burst-bar?case=4ea374ef-c6d5-4a23-8af1-d5bcd5f0540b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional workspace or app name for page title and TSX export | Looma Studio |
| `[COUNT_LOVE]` | Starter count for Love Heart reaction | 42 |
| `[COUNT_FIRE]` | Starter count for Fire Flame reaction | 28 |
| `[COUNT_CLAP]` | Starter count for Bravo Clap reaction | 19 |
| `[COUNT_SPARK]` | Starter count for Mind-Blown Spark reaction | 14 |
| `[POPOVER_TITLE]` | Compact header inside the expandable '+ More' reaction popover | Quick Reactions |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/playful-emoji-reaction-burst-bar.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add playful-emoji-reaction-burst-bar`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A design portfolio or studio site: set [BRAND] to your studio name and swap the six dock badges for reactions clients can leave on each case study.
- A creator community feed: keep the combo bursts and raise the starter counts in [COUNT_LOVE], [COUNT_FIRE] and [COUNT_CLAP] so busy posts open already lively.
- A documentation or changelog page: relabel [POPOVER_TITLE] to "Was this useful?" and use the badges as lightweight feedback on each release note.
- An indie app launch page: set [BRAND] to your product and point the reaction counts at a shared store so visitors see live totals.

## FAQ

### Is the Playful Emoji Reaction Burst Bar free to use, and what do I get?
The Playful Emoji Reaction Burst Bar is a free template. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and study it on your own projects. Commercial and client work needs Pro, which also gives you the full prompt and the demo source code.

### How do I add my own reaction badges to the Playful Emoji Reaction Burst Bar?
The Playful Emoji Reaction Burst Bar ships with six dock badges and eight more in the quick-reaction popover, all drawn as original inline SVG. To add your own, draw a new SVG badge in the same multi-color style and register it next to the Love Heart, Fire Flame, Bravo Clap, Mind-Blown Spark, Ship-It Rocket and Gold Trophy entries, then give it a starter count. Keep the badges vector rather than platform emoji glyphs so the spring magnification stays crisp.

### What are the brand and count variables I can change in the prompt?
The Playful Emoji Reaction Burst Bar prompt exposes [BRAND] for the workspace or app name used in the page title and exported code comments, four starter counters [COUNT_LOVE], [COUNT_FIRE], [COUNT_CLAP] and [COUNT_SPARK], and [POPOVER_TITLE] for the header of the quick-reaction popover. Change those values before you generate, and rewrite any copy that references them so the labels still match the numbers.

### How does the combo counter and sound work when someone taps a reaction?
Rapid taps on the same badge inside the combo window raise a floating multiplier above that pill, stepping from x2 up to x5 and beyond, and each tap launches physics sprites such as stars, rings and confetti pills from the button itself. Every tap also plays a short synthesized pop that rises in pitch with the streak, with a chime at the x5 and x10 milestones. A mute toggle sits in the bottom-right corner pill.

### Can I drop the Playful Emoji Reaction Burst Bar into my own React project?
The Playful Emoji Reaction Burst Bar includes a copyable React TypeScript snippet in the collapsible corner pill, built with Tailwind CSS and no external CDN links or audio files. The reaction bar, badge icons, popover, particle canvas and audio code are kept separate from the corner controls, so you can copy the bar into an existing app and keep the sound, bursts and multi-tap combo behaviour intact.

### How do I install or reuse the Playful Emoji Reaction Burst Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/playful-emoji-reaction-burst-bar.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add playful-emoji-reaction-burst-bar) and replace [BRAND], [COUNT_LOVE], [COUNT_FIRE] and [COUNT_CLAP] inside Claude Code, Cursor, or Codex.

### Does Playful Emoji Reaction Burst Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Playful Emoji Reaction Burst Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Playful Emoji Reaction Burst Bar in personal and commercial projects?
Playful Emoji Reaction Burst Bar's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Playful Emoji Reaction Burst Bar on VibeFather](https://vibefather.ai/components/playful-emoji-reaction-burst-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
