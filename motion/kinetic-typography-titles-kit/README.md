# Kinetic Typography Titles Kit

> 16 deterministic 60fps kinetic title & opener animations with scrubbable playhead, 16:9/9:16/alpha toggle, WebM export & GSAP/Remotion code.

<a href="https://vibefather.ai/motion/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/kinetic-typography-titles-kit/bf142848-4abf-407e-9713-0d92bbdcd7ad/webp.fe6a6d47a6.webp" width="100%" alt="Kinetic Typography Titles Kit — 16 Deterministic Kinetic Typography Title Blocks built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A precision motion studio of 16 deterministic 60fps kinetic typography title blocks ready for product launch films, YouTube openers, and web hero animations. Scrub every animation frame-by-frame via pure time-driven rendering (`renderAt(t)`), edit your headline and kicker live, toggle 16:9 / 9:16 / Transparent Alpha checkerboards, record 60fps WebM or crisp 2x PNG frames, and copy clean HTML+GSAP (HyperFrames-compatible) or Remotion TSX code.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Dark, Editorial, Swiss |
| Effects | Text Animation, Generative / Canvas |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/kinetic-typography-titles-kit?case=bf142848-4abf-407e-9713-0d92bbdcd7ad&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/kinetic-typography-titles-kit/bf142848-4abf-407e-9713-0d92bbdcd7ad/shot_desktop.d2a9583850.webp" width="100%" alt="Kinetic Typography Titles Kit — TypeMotion — 16 Kinetic Title Openers, built by Claude Opus 5.6 in Cursor"></a><br>
<b>TypeMotion — 16 Kinetic Title Openers</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Cursor · <a href="https://vibefather.ai/motion/kinetic-typography-titles-kit?case=bf142848-4abf-407e-9713-0d92bbdcd7ad&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[STUDIO_NAME]` | Motion studio name | TypeMotion |
| `[HEADLINE_TEXT]` | Default hero title | SHIP WITHOUT LIMITS |
| `[KICKER_TEXT]` | Default kicker line | SERIES 04 · MOTION SPEC |

## How to use it

1. Open the [live 60fps stage](https://vibefather.ai/motion/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Copy [prompt.md](prompt.md) (or run `npx vibefather add kinetic-typography-titles-kit`) and grab ready-to-use HyperFrames, Remotion and Web snippets on the [motion page](https://vibefather.ai/motion/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

## Make it yours

- A launch film studio: set STUDIO_NAME to your label, change HEADLINE_TEXT to the product name, and export 60fps WebM openers for each release.
- A YouTube channel: pick the 9:16 or 16:9 preset, set the kicker to your episode number, and export a PNG frame for the thumbnail.
- A SaaS marketing team: use the Swiss Grids and Tech Decodes blocks for feature announcements, then copy the Remotion TSX into your own site.
- A freelance motion designer: keep the studio as a client-facing preview, swap the accent color per brand, and copy the GSAP code to hand off.

## FAQ

### What do I get in the Kinetic Typography Titles Kit if it's free?
The Kinetic Typography Titles Kit is a free template, and its published prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. The prompt builds a single-page motion studio with 16 kinetic title animations, a scrubbable timeline, a 16:9, 9:16 and transparent alpha switcher, 60fps WebM and 2x PNG export, and a three-tab code exporter for HTML with GSAP, Remotion TSX and an AI motion prompt. Commercial or client use needs a VibeFather Pro license.

### How do I export a kinetic title as a video or a transparent PNG frame?
The Kinetic Typography Titles Kit records the canvas through the browser's MediaRecorder to produce a 60fps WebM video, and it also saves a crisp 2x PNG frame at the current playhead position. Switch the backdrop to the transparent alpha checkerboard first if you need a background-free asset to drop over footage in an editor. Output is written from the canvas in the browser, so no server or external service is involved.

### Can I change the headline, kicker and accent color without editing code?
Yes. The right-hand inspector in the Kinetic Typography Titles Kit has live headline and kicker fields, accent color presets, and speed and easing controls, so every one of the 16 title blocks updates on the canvas as you type. The defaults come from the STUDIO_NAME, HEADLINE_TEXT and KICKER_TEXT variables, which you set once in the prompt and then rewrite in the content file if your wording differs.

### Is the exported GSAP or Remotion code safe to paste into my own project?
The code exporter in the Kinetic Typography Titles Kit writes clean ES module imports such as importing GSAP from its package or pulling useCurrentFrame and interpolate from Remotion, with no CDN script tags and no external font URLs. Each block renders from a pure time-driven function, so the same timing plays back consistently in your own React project. Fonts are self-hosted, so bring the same typefaces with you.

### How do I install the Kinetic Typography Titles Kit into my project?
Run npx vibefather add kinetic-typography-titles-kit to pull the Kinetic Typography Titles Kit into your workspace, or hand the published prompt to an AI coding agent such as Cursor, Claude Code or Codex and let it scaffold the studio. The build produces static files with no backend and no external APIs, and the demo was built with Claude Opus 5.6 in Cursor.

### How do I export 60fps video or code from Kinetic Typography Titles Kit?
Customize the text, palette, and timing directly in the live Kinetic Typography Titles Kit stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Kinetic Typography Titles Kit into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull kinetic-typography-titles-kit and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### Can I use Kinetic Typography Titles Kit in YouTube videos, product demos, or commercial apps?
Kinetic Typography Titles Kit is free to preview, customize, and use in personal non-commercial projects under CC BY-NC 4.0. Commercial campaigns, client videos, and commercial software products are covered by VibeFather Pro.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Kinetic Typography Titles Kit on VibeFather](https://vibefather.ai/motion/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
