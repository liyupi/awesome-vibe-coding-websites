# Mobile Morphing Bottom Tab Bar

> Standalone tactile mobile bottom tab bar with spring-sliding active pill, pulsing unread badge, and radial '+' orb.

<a href="https://vibefather.ai/components/mobile-morphing-bottom-tab-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-morphing-bottom-tab-bar/c8a3d926-844a-4ba9-9196-9e4c55dde09e/webp.8ca2ed066e.webp" width="100%" alt="Mobile Morphing Bottom Tab Bar — Tactile Mobile Bottom Tab Bar Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-morphing-bottom-tab-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Morphing Bottom Tab Bar is a standalone, zero-chrome mobile navigation primitive presented on a crisp frosted-daylight studio stage. Built for product designers, frontend engineers, and mobile web teams prototyping tactile navigation, the component centers a sculpted 375px-class translucent glass dock without distracting marketing headers, phone bezels, or outer page clutter. Four primary navigation tabs flank an elevated cobalt-indigo center action orb that smoothly rotates and fans open three staggered radial quick-create pills on tap. Switching tabs drives a physics-based spring highlight capsule that glides and morphs cleanly across slots while icons subtly shift stroke weight and tint. An animated coral unread badge pulses continuously on the Inbox slot until visited, then clears with crisp micro-feedback and can be re-triggered for testing. Interactive Web Audio API synthesis delivers optional soft mechanical tap clicks and gentle radial fan chimes unlocked on first user gesture. A compact floating Controls and Code pill anchored strictly in the bottom-right corner lets visitors toggle light and dark dock surfaces, switch spring damping presets between Snappy, Bouncy, and Silk, test unread badge states, mute audio, and copy clean self-contained React and Tailwind TSX code directly into their own projects. All copy, tab labels, quick-create actions, and accent tokens live in a single content module so teams can rebrand the navigation primitive in seconds.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Frosted Daylight Product, Glass, Minimal |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-morphing-bottom-tab-bar.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-morphing-bottom-tab-bar?case=c8a3d926-844a-4ba9-9196-9e4c55dde09e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-morphing-bottom-tab-bar/c8a3d926-844a-4ba9-9196-9e4c55dde09e/shot_desktop.29a4453033.webp" width="100%" alt="Mobile Morphing Bottom Tab Bar — Camber Productivity Dock, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Camber Productivity Dock</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-morphing-bottom-tab-bar?case=c8a3d926-844a-4ba9-9196-9e4c55dde09e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App or design system name | Camber |
| `[TAB_LABELS]` | Four primary navigation tab labels (comma-separated) | Home, Explore, Inbox, Profile |
| `[QUICK_ACTIONS]` | Three radial quick-create action labels (comma-separated) | New Note, Voice Clip, Quick Snap |
| `[ACCENT_HEX]` | Primary accent hex color | #2563EB |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-morphing-bottom-tab-bar.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-morphing-bottom-tab-bar`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A habit-tracking app: set [BRAND] to your product, rename [TAB_LABELS] to Today, Stats, Journal and Me, and point [QUICK_ACTIONS] at the entries people log most.
- A design system team: keep the studio stage as an internal component spec page, set [ACCENT_HEX] to your brand token, and use the code pill to hand off the dock to engineers.
- A field-service tool: swap [QUICK_ACTIONS] for New Job, Photo and Note so technicians can create records from the center orb without leaving any tab.
- A portfolio or product launch page: embed the dock as a live interaction sample, set [BRAND] to your studio name, and let visitors test the spring presets before contacting you.

## FAQ

### What is the Mobile Morphing Bottom Tab Bar template and is it free to use?
The Mobile Morphing Bottom Tab Bar is a standalone React and Tailwind CSS navigation component with a spring-sliding active pill, a pulsing unread badge, and a radial quick-create orb. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client projects need Pro, which also includes the demo source code.

### How do I change the tab labels, quick-create actions and accent color?
Set [BRAND] to your app name, [TAB_LABELS] to four one-word tab names, [QUICK_ACTIONS] to three short create actions, and [ACCENT_HEX] to your primary color. All defaults live in one content module, so the dock, the active pill tint, the center orb and the copyable code snippet update together without touching the layout or motion.

### Can I copy the tab bar code into my own React project?
Yes. The floating Controls and Code pill in the bottom-right corner lets you copy self-contained React and Tailwind TSX for the dock directly into your own project. The generated snippet reflects your current brand name and labels, and the spring presets and audio behavior travel with it, so you can drop the navigation primitive into an existing app.

### What do the Snappy, Bouncy and Silk spring presets change?
The three presets change the physics of the sliding highlight pill and the radial quick-create fan. Snappy is the default with a firm, quick settle, Bouncy overshoots more before resting, and Silk is slower and softer. Every preset collapses to instant transitions when the visitor has reduced motion enabled, so the dock stays usable either way.

### How does the sound work, and can visitors mute it?
The Mobile Morphing Bottom Tab Bar synthesizes its own tap clicks, radial fan chimes and badge-clear ticks with the Web Audio API, so there are no audio files to host. Audio only starts after the visitor's first tap or key press, and the Controls pill includes a mute toggle for anyone who prefers a silent dock.

### How do I install or reuse the Mobile Morphing Bottom Tab Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-morphing-bottom-tab-bar.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-morphing-bottom-tab-bar) and replace [BRAND], [TAB_LABELS], [QUICK_ACTIONS] and [ACCENT_HEX] inside Claude Code, Cursor, or Codex.

### Does Mobile Morphing Bottom Tab Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Morphing Bottom Tab Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Morphing Bottom Tab Bar in personal and commercial projects?
Mobile Morphing Bottom Tab Bar's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Morphing Bottom Tab Bar on VibeFather](https://vibefather.ai/components/mobile-morphing-bottom-tab-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
