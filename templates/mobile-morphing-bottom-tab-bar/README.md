# Mobile Morphing Bottom Tab Bar

> Standalone tactile mobile bottom tab bar with spring-sliding active pill, pulsing unread badge, and radial '+' orb.

<a href="https://vibefather.ai/templates/mobile-morphing-bottom-tab-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-morphing-bottom-tab-bar/c8a3d926-844a-4ba9-9196-9e4c55dde09e/webp.8ca2ed066e.webp" width="100%" alt="Mobile Morphing Bottom Tab Bar — Tactile Mobile Bottom Tab Bar Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-morphing-bottom-tab-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Morphing Bottom Tab Bar is a standalone, zero-chrome mobile navigation primitive presented on a crisp frosted-daylight studio stage. Built for product designers, frontend engineers, and mobile web teams prototyping tactile navigation, the component centers a sculpted 375px-class translucent glass dock without distracting marketing headers, phone bezels, or outer page clutter. Four primary navigation tabs flank an elevated cobalt-indigo center action orb that smoothly rotates and fans open three staggered radial quick-create pills on tap. Switching tabs drives a physics-based spring highlight capsule that glides and morphs cleanly across slots while icons subtly shift stroke weight and tint. An animated coral unread badge pulses continuously on the Inbox slot until visited, then clears with crisp micro-feedback and can be re-triggered for testing. Interactive Web Audio API synthesis delivers optional soft mechanical tap clicks and gentle radial fan chimes unlocked on first user gesture. A compact floating Controls and Code pill anchored strictly in the bottom-right corner lets visitors toggle light and dark dock surfaces, switch spring damping presets between Snappy, Bouncy, and Silk, test unread badge states, mute audio, and copy clean self-contained React and Tailwind TSX code directly into their own projects. All copy, tab labels, quick-create actions, and accent tokens live in a single content module so teams can rebrand the navigation primitive in seconds.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Frosted Daylight Product](../../styles/frosted-daylight.md), [Glass](../../styles/glass.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-morphing-bottom-tab-bar?case=c8a3d926-844a-4ba9-9196-9e4c55dde09e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-morphing-bottom-tab-bar/c8a3d926-844a-4ba9-9196-9e4c55dde09e/shot_desktop.29a4453033.webp" width="100%" alt="Mobile Morphing Bottom Tab Bar — Camber Productivity Dock, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Camber Productivity Dock</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-morphing-bottom-tab-bar?case=c8a3d926-844a-4ba9-9196-9e4c55dde09e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add mobile-morphing-bottom-tab-bar` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a mobile morphing bottom tab bar website template with AI?
Copy the prompt from this page or run npx vibefather add mobile-morphing-bottom-tab-bar, replace [BRAND], [TAB_LABELS], [QUICK_ACTIONS] and [ACCENT_HEX] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Morphing Bottom Tab Bar website template demo?
The Camber Productivity Dock case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Morphing Bottom Tab Bar website template use?
Mobile Morphing Bottom Tab Bar is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Mobile Morphing Bottom Tab Bar website template for a client or a business?
The Mobile Morphing Bottom Tab Bar website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Mobile Morphing Bottom Tab Bar website template work on mobile?
Yes. Every Mobile Morphing Bottom Tab Bar build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Morphing Bottom Tab Bar on VibeFather](https://vibefather.ai/templates/mobile-morphing-bottom-tab-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
