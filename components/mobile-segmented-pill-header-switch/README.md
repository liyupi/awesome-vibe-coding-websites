# Mobile Segmented Pill Header Switch

> Zero-chrome frosted glass mobile segmented pill header with spring thumb, icon morphs, unread dot, and soft Web Audio ticks.

<a href="https://vibefather.ai/components/mobile-segmented-pill-header-switch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-segmented-pill-header-switch/57b2669e-28c7-4955-b0e7-ebc4c9d76ee8/webp.f1f3dd78f6.webp" width="100%" alt="Mobile Segmented Pill Header Switch — Frosted Glass Mobile Segmented Switcher built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-segmented-pill-header-switch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Segmented Pill Header Switch is a standalone, zero-chrome mobile UI component built for modern tactile web apps, design systems, and responsive navigation headers. Centered on a clean frosted daylight studio canvas with zero surrounding marketing chrome, the component showcases a translucent optical-glass rail containing four interactive view modes tracked by a spring-gliding pill thumb. Each switch triggers subtle SVG icon morphs, shifts an animated unread indicator dot, and plays an optional soft mechanical tick synthesized purely through the browser Web Audio API without external sound files. An integrated frosted light and smoked-dark toggle lets visitors inspect how specular highlights, inner borders, and backdrop blur adapt across light porcelain and obsidian surfaces, while a synchronized compact view strip directly beneath the header demonstrates live state transitions and interactive unread clearing. Designers and frontend engineers can open the unobtrusive bottom-right Controls and Code pills to tune spring physics presets, toggle the unread pulse, test audio feedback, or copy clean TypeScript and CSS code straight into any React and Tailwind project. Every label, brand identifier, accent color, and segment list is centralized in a single content module so teams can swap domains in seconds while maintaining crisp 390px mobile ergonomics and full keyboard accessibility.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Frosted Daylight Product, Glass, Minimal |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-segmented-pill-header-switch.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-segmented-pill-header-switch?case=57b2669e-28c7-4955-b0e7-ebc4c9d76ee8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-segmented-pill-header-switch/57b2669e-28c7-4955-b0e7-ebc4c9d76ee8/shot_desktop.1d013c2b61.webp" width="100%" alt="Mobile Segmented Pill Header Switch — Calyx Notes Switcher, built by GPT-6.3 Astra in Codex"></a><br>
<b>Calyx Notes Switcher</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-segmented-pill-header-switch?case=57b2669e-28c7-4955-b0e7-ebc4c9d76ee8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App brand name | Calyx |
| `[SEGMENT_LABELS]` | Four segment tab labels | Inbox, Focus, Pulse, Vault |
| `[ACCENT_COLOR]` | Primary active accent hex | #2563EB |
| `[UNREAD_BADGE_COLOR]` | Unread indicator dot hex | #F43F5E |
| `[DEFAULT_TAB]` | Initial active segment | Inbox |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-segmented-pill-header-switch.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-segmented-pill-header-switch`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A design-system team: set the brand to your library name, rename the four segments to your core views, and keep the code pill as the handoff snippet.
- A task or note app launch: point the segments at Inbox, Focus, Pulse and Vault, set the accent to your product color, and wire the preview rows to real items.
- A studio portfolio: replace the unread dot with a subtle new-project indicator and swap the preview strip for recent case study rows.
- A mobile dashboard for a field team: rename the segments to your main work modes, set the default tab, and keep the audio tick muted by default.

## FAQ

### Is the Mobile Segmented Pill Header Switch template free to use?
The Mobile Segmented Pill Header Switch prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial work, including client projects, needs Pro. The template page shows the brief, stack and variables publicly, while the full prompt and the source code of the built demo come with Pro.

### How do I change the brand name, tab labels and colors in the pill header?
Set the brand name, the four segment labels, the active accent color, the unread dot color and the default tab in one content module. The default values are Calyx, Inbox, Focus, Pulse and Vault, a blue accent and a coral unread dot. Changing those values updates the header, the preview strip and the copyable code snippet.

### How does the spring thumb and the sound tick actually work on the segmented header?
The active pill thumb is driven by Motion spring physics, with Snappy, Silky and Crisp presets you can tune from the bottom-right Controls pill. Each switch also plays a soft mechanical tick synthesized with the browser Web Audio API, unlocked only on a user gesture, so no sound files are loaded. The mute button sits in the header.

### Can I copy the segmented pill header into my own React and Tailwind project?
Yes. The bottom-right Controls and Code pills open a panel with the segment labels, spring presets, unread pulse and audio toggles, plus a copyable TypeScript and CSS snippet of the standalone component. The component is isolated from the studio stage, so you can paste it into a React and Tailwind CSS project and keep your own content.

### Does the pill header respect keyboard navigation and reduced motion settings?
The segmented rail works as a tablist with arrow keys, Home and End, and focus rings in the accent color. Visitors who prefer reduced motion get instant opacity changes instead of spring glides and icon morphs. The frosted light and smoked dark surface toggle crossfades the glass tint, border and shadow.

### How do I install or reuse the Mobile Segmented Pill Header Switch UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-segmented-pill-header-switch.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-segmented-pill-header-switch) and replace [BRAND], [SEGMENT_LABELS], [ACCENT_COLOR] and [UNREAD_BADGE_COLOR] inside Claude Code, Cursor, or Codex.

### Does Mobile Segmented Pill Header Switch work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Segmented Pill Header Switch includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Segmented Pill Header Switch in personal and commercial projects?
Mobile Segmented Pill Header Switch's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Segmented Pill Header Switch on VibeFather](https://vibefather.ai/components/mobile-segmented-pill-header-switch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
