# Magnetic Optical Dock Magnifier <sup>PRO</sup>

> Optical-glass floating dock with 8 original studio icons, Gaussian proximity lift, spring click bounce, and Web Audio.

<a href="https://vibefather.ai/templates/magnetic-optical-dock-magnifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/magnetic-optical-dock-magnifier/e5362e78-3a22-43b8-8b8b-412e63b3b433/webp.279cd167a1.webp" width="100%" alt="Magnetic Optical Dock Magnifier — Optical Glass Magnetic Dock Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/magnetic-optical-dock-magnifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A Pure Studio Stage standalone floating dock component built for creative suites, developer workspaces, spatial web apps, and interactive design portfolios. Centered on a uniform crisp porcelain studio canvas with generous breathing room and zero surrounding page chrome, the translucent optical-glass dock houses eight completely original hand-crafted vector studio app icons—Canvas, Shader, Console, Notes, Synth, Metrics, Vault, and Command—each styled with layered aurora tints, inner optical bevels, and zero third-party trademarks. Sweeping the pointer across the dock drives continuous 60fps Gaussian proximity physics that smoothly magnifies hovered and neighboring icons up to 1.52x, lifts them upward with magnetic spacing expansion, and glides a frosted glass tooltip pill cleanly overhead. Clicking any icon triggers a crisp elastic spring bounce that toggles its luminous active status dot below the tile, accompanied by subtle gesture-gated Web Audio tactile glass clicks. A minimal bottom-right corner capsule tagged with data-vf-stage-chrome houses a one-click Light/Dark stage theme switcher, sound mute toggle, magnification physics controls, and a decoupled copyable shadcn/Tailwind React TypeScript code drawer.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | UI Component, [SaaS](../../types/saas.md) |
| Style | [Glass](../../styles/glass.md), [Minimal](../../styles/minimal.md), [Aurora](../../styles/aurora.md) |
| Effects | Cursor Effects, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/magnetic-optical-dock-magnifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/magnetic-optical-dock-magnifier?case=e5362e78-3a22-43b8-8b8b-412e63b3b433&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/magnetic-optical-dock-magnifier/e5362e78-3a22-43b8-8b8b-412e63b3b433/shot_desktop.1f635896a4.webp" width="100%" alt="Magnetic Optical Dock Magnifier — Prisma Suite Studio Dock, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Prisma Suite Studio Dock</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/magnetic-optical-dock-magnifier?case=e5362e78-3a22-43b8-8b8b-412e63b3b433&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional studio suite name for document title and exported TSX comments | Prisma Suite |
| `[APP_ONE]` | Label for the first original dock studio icon | Canvas |
| `[APP_TWO]` | Label for the second original dock studio icon | Shader |
| `[APP_THREE]` | Label for the third original dock studio icon | Console |
| `[APP_FOUR]` | Label for the fourth original dock studio icon | Notes |
| `[MAX_SCALE]` | Peak Gaussian magnification scale multiplier on hover | 1.52 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/magnetic-optical-dock-magnifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design studio portfolio: set [BRAND] to your studio name, rename the eight icons to your services and link each active dot to a case study or contact panel.
- A creative suite product launch: keep the aurora glass dock, rename [APP_ONE] to [APP_FOUR] for your real tools and point the tooltip labels at your feature pages.
- A developer workspace demo: relabel the icons as build, deploy, logs and docs, then embed the dock as a floating toolbar over your own dashboard layout.
- An interactive design portfolio for a freelancer: use the dock as a navigation bar where each icon opens a project, with the stage theme switched to obsidian for a darker personal brand.

## FAQ

### How do I swap the eight dock icons for my own app icons?
The Magnetic Optical Dock Magnifier ships with eight original vector icons: Canvas, Shader, Console, Notes, Synth, Metrics, Vault and Command. Four are renameable through the prompt variables [APP_ONE] to [APP_FOUR], and all eight are hand-built inline SVG tiles you can redraw in the same aurora gradient and glass bevel style. Keep them original: no third-party brand marks. The active status dots and tooltip labels follow whatever names you give them.

### Can I change how strongly the icons magnify when I hover over them?
Yes. Peak magnification is controlled by the [MAX_SCALE] variable, which defaults to 1.52 and accepts a value between 1.35 and 1.70. The Gaussian falloff uses a sigma of 86 pixels, so neighboring icons lift and spread apart as the pointer approaches. The live demo also includes a Controls popover in the bottom-right corner capsule where you can adjust the magnification physics and compare settings before editing the prompt.

### Does the dock make sound, and can visitors turn it off?
The Magnetic Optical Dock Magnifier synthesizes its own clicks with the Web Audio API, so there are no audio files to host. Activating an icon plays a glassy click with a slight upward pitch, deactivating plays a softer tap, and gliding between icons adds faint ascending ticks. Audio only starts after a direct pointer or keyboard gesture, and a Mute toggle sits in the bottom-right corner capsule.

### Can I use this dock inside a larger site or app instead of a standalone stage?
The Magnetic Optical Dock Magnifier is built as a self-contained floating dock component on a plain studio canvas with no header, footer or marketing copy, so it drops into a larger workspace or portfolio. The corner capsule holds a Light/Dark stage switcher, mute toggle, physics controls and a copyable React and Tailwind CSS code drawer, so you can lift the dock and its audio logic into your own project and style it around your existing layout.

### How do I make the dock usable with a keyboard and reduced motion settings?
The Magnetic Optical Dock Magnifier supports Left and Right arrow keys to move focus across the dock, magnifying the focused icon and showing its frosted tooltip pill above the tray. Under a prefers-reduced-motion setting, the heavy scaling is disabled so icons stay at resting size while labels and active dots still respond. Keyboard activation also triggers the spring bounce and the Web Audio click, so the dock stays operable without a pointer.

### How do I build a magnetic optical dock magnifier website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add magnetic-optical-dock-magnifier, replace [BRAND], [APP_ONE], [APP_TWO] and [APP_THREE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Magnetic Optical Dock Magnifier website template demo?
The Prisma Suite Studio Dock case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Magnetic Optical Dock Magnifier website template use?
Magnetic Optical Dock Magnifier is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and cursor effects, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Magnetic Optical Dock Magnifier website template free to use?
Magnetic Optical Dock Magnifier is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Magnetic Optical Dock Magnifier website template work on mobile?
Yes. Every Magnetic Optical Dock Magnifier build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Magnetic Optical Dock Magnifier on VibeFather](https://vibefather.ai/templates/magnetic-optical-dock-magnifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
