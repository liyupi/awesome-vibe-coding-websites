# Split-Curtain Kinetic Title Motion

> Editorial split-mask headline opener studio with 60fps canvas scrubbing, WebM export, and copyable code.

<a href="https://vibefather.ai/templates/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/split-curtain-kinetic-title-motion/2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc/webp.a043e53a00.webp" width="100%" alt="Split-Curtain Kinetic Title Motion — Split-Mask Editorial Title Motion Studio built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Split-Curtain Kinetic Title Motion is a standalone 60fps browser studio dedicated to one high-craft typographic animation: a razor-sharp horizontal hairline that draws across the frame and parts two opposing masked curtains to reveal stacked editorial headlines. Designed for motion designers, video editors, creators, and frontend developers, the workspace centers on an uninterrupted cinema stage that loops smoothly on load and switches instantly between 16:9 widescreen, 9:16 vertical, 1:1 square, and transparent alpha checkerboard mattes. Every motion phase is driven by a deterministic normalized timeline from 0 to 1, allowing frame-accurate playhead scrubbing, single-frame stepping, playback speed adjustment, and keyboard transport shortcuts without timing drift. Beside the stage, a tactile inspector panel controls upper and lower headline copy, monospaced kicker text, blade accent color swatches, stage backdrop themes, curtain split geometry, blade weight, duration, easing curves, and optional Web Audio mechanical shutter feedback that stays muted until enabled. When a lockup is ready for production, built-in offline exporters record real 60fps WebM video directly from the canvas stream and capture crisp 2x transparent PNG snapshots for compositing. A synchronized code panel turns the active parameters into copyable HTML plus GSAP, Remotion TSX, and React Motion snippets with local module imports and zero external CDN dependencies. Built on Vite, React, TypeScript, Tailwind CSS, and self-hosted OFL fonts, the template adapts cleanly from a spacious desktop workstation to a 390px mobile layout while keeping all defaults in one content file so any team can rebrand it for editorial titles, product announcements, or exhibition graphics in minutes.

| | |
|---|---|
| Category | [Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) |
| Site type | [Visual Generator](../../types/visual-asset.md) |
| Style | [Editorial](../../styles/editorial.md), [Swiss](../../styles/swiss.md), [Dark](../../styles/dark.md) |
| Effects | Text Animation, Generative / Canvas, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/split-curtain-kinetic-title-motion?case=2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/split-curtain-kinetic-title-motion/2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc/shot_desktop.9e26b8971f.webp" width="100%" alt="Split-Curtain Kinetic Title Motion — Editorial magazine title, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Editorial magazine title</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/split-curtain-kinetic-title-motion?case=2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio brand name | FolioCut |
| `[TOP_HEADLINE]` | Upper split headline | QUIET FORM |
| `[BOTTOM_HEADLINE]` | Lower split headline | LOUD MOTION |
| `[KICKER_LABEL]` | Editorial kicker metadata | ISSUE 04 · EDITORIAL OPENER |
| `[ACCENT_HEX]` | Primary hairline blade accent | #FF4D2E |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add split-curtain-kinetic-title-motion` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A magazine or journal launching an issue: set the kicker to the issue line, stack the cover lines as upper and lower headlines, and export a transparent PNG for the homepage hero.
- A product team announcing a release: put the product name above the blade and the launch line below, use 9:16 for social, and export WebM for the announcement post.
- A motion designer building a title card reel: keep the 16:9 stage, tune blade weight and easing, and copy the Remotion TSX snippet into your own project.
- An exhibition or gallery show: name the show in the kicker, set the artist and title as the two headlines, and use the 1:1 matte for printed signage.

## FAQ

### Can I export the split-curtain title as a video or transparent PNG, and is that done in the browser?
Split-Curtain Kinetic Title Motion exports offline in the browser with no backend. The Export WebM button records a real 60fps WebM video straight from the canvas stream, and PNG 2x captures transparent snapshots for compositing. Switch to the Alpha aspect mode first, where the background clears to full transparency over a checkerboard, so you can confirm the cutout edges before saving.

### How do I change the two headline lines, the kicker text and the vermilion blade color?
Open the inspector panel beside the cinema stage and edit the upper headline, lower headline, monospaced kicker label, blade accent swatches, curtain split geometry, blade weight, duration and easing curves. Defaults live in one content file, so replacing the brand name, both headlines, the kicker and the accent hex updates the whole studio, the exported filenames and the code snippets together.

### What code does the studio generate for my own project?
The synchronized code panel turns your active parameters into copyable HTML plus GSAP, Remotion TSX and React Motion snippets, with local module imports and no external CDN dependencies. Every motion phase is driven by a normalized timeline from 0 to 1, so the snippet reproduces the same hairline draw, split-curtain reveal and retraction you scrubbed on the stage.

### Can I scrub through the animation frame by frame instead of just watching it loop?
Split-Curtain Kinetic Title Motion runs on a deterministic timeline from 0 to 1, so the transport bar lets you drag the playhead, step a single frame at a time, and adjust playback speed with keyboard shortcuts. The loop seam is hidden by the hairline collapsing to a pinpoint spark near the end. With reduced motion enabled, the studio pauses on the peak showcase frame with both headlines sharp.

### Is the motion studio free to use, and what do I get without a Pro membership?
Split-Curtain Kinetic Title Motion is a free template, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro. The published prompt, the stack and the variables are visible on the page, and Pro members get the full prompt plus the source code of the live demos.

### How do I build a Split-Curtain kinetic title motion website template with AI?
Copy the prompt from this page or run npx vibefather add split-curtain-kinetic-title-motion, replace [BRAND], [TOP_HEADLINE], [BOTTOM_HEADLINE] and [KICKER_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Split-Curtain Kinetic Title Motion website template demo?
The Editorial magazine title case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Split-Curtain Kinetic Title Motion website template use?
Split-Curtain Kinetic Title Motion is a single-page website template tailored for product launches and showcasing work, built with React and Tailwind CSS and text animation, generative / canvas and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Split-Curtain Kinetic Title Motion website template for a client or a business?
The Split-Curtain Kinetic Title Motion website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Split-Curtain Kinetic Title Motion website template work on mobile?
Yes. Every Split-Curtain Kinetic Title Motion build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) · [Split-Curtain Kinetic Title Motion on VibeFather](https://vibefather.ai/templates/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
