# Split-Curtain Kinetic Title Motion

> Editorial split-mask headline opener studio with 60fps canvas scrubbing, WebM export, and copyable code.

<a href="https://vibefather.ai/motion/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/split-curtain-kinetic-title-motion/2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc/webp.a043e53a00.webp" width="100%" alt="Split-Curtain Kinetic Title Motion — Split-Mask Editorial Title Motion Studio built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Split-Curtain Kinetic Title Motion is a standalone 60fps browser studio dedicated to one high-craft typographic animation: a razor-sharp horizontal hairline that draws across the frame and parts two opposing masked curtains to reveal stacked editorial headlines. Designed for motion designers, video editors, creators, and frontend developers, the workspace centers on an uninterrupted cinema stage that loops smoothly on load and switches instantly between 16:9 widescreen, 9:16 vertical, 1:1 square, and transparent alpha checkerboard mattes. Every motion phase is driven by a deterministic normalized timeline from 0 to 1, allowing frame-accurate playhead scrubbing, single-frame stepping, playback speed adjustment, and keyboard transport shortcuts without timing drift. Beside the stage, a tactile inspector panel controls upper and lower headline copy, monospaced kicker text, blade accent color swatches, stage backdrop themes, curtain split geometry, blade weight, duration, easing curves, and optional Web Audio mechanical shutter feedback that stays muted until enabled. When a lockup is ready for production, built-in offline exporters record real 60fps WebM video directly from the canvas stream and capture crisp 2x transparent PNG snapshots for compositing. A synchronized code panel turns the active parameters into copyable HTML plus GSAP, Remotion TSX, and React Motion snippets with local module imports and zero external CDN dependencies. Built on Vite, React, TypeScript, Tailwind CSS, and self-hosted OFL fonts, the template adapts cleanly from a spacious desktop workstation to a 390px mobile layout while keeping all defaults in one content file so any team can rebrand it for editorial titles, product announcements, or exhibition graphics in minutes.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Editorial, Swiss, Dark |
| Effects | Text Animation, Generative / Canvas, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/split-curtain-kinetic-title-motion?case=2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/split-curtain-kinetic-title-motion/2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc/shot_desktop.9e26b8971f.webp" width="100%" alt="Split-Curtain Kinetic Title Motion — Editorial magazine title, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Editorial magazine title</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/split-curtain-kinetic-title-motion?case=2f8d7dea-4b95-4c97-9473-6f6bf5bfecbc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Open the [live 60fps stage](https://vibefather.ai/motion/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Copy [prompt.md](prompt.md) (or run `npx vibefather add split-curtain-kinetic-title-motion`) and grab ready-to-use HyperFrames, Remotion and Web snippets on the [motion page](https://vibefather.ai/motion/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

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

### How do I export 60fps video or code from Split-Curtain Kinetic Title Motion?
Customize the text, palette, and timing directly in the live Split-Curtain Kinetic Title Motion stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Split-Curtain Kinetic Title Motion into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull split-curtain-kinetic-title-motion and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### Can I use Split-Curtain Kinetic Title Motion in YouTube videos, product demos, or commercial apps?
Split-Curtain Kinetic Title Motion is free to preview, customize, and use in personal non-commercial projects under CC BY-NC 4.0. Commercial campaigns, client videos, and commercial software products are covered by VibeFather Pro.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Split-Curtain Kinetic Title Motion on VibeFather](https://vibefather.ai/motion/split-curtain-kinetic-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
