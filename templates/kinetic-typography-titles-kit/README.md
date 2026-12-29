# Kinetic Typography Titles Kit

> 16 deterministic 60fps kinetic title & opener animations with scrubbable playhead, 16:9/9:16/alpha toggle, WebM export & GSAP/Remotion code.

<a href="https://vibefather.ai/templates/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/kinetic-typography-titles-kit/bf142848-4abf-407e-9713-0d92bbdcd7ad/webp.fe6a6d47a6.webp" width="100%" alt="Kinetic Typography Titles Kit — 16 Deterministic Kinetic Typography Title Blocks built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A precision motion studio of 16 deterministic 60fps kinetic typography title blocks ready for product launch films, YouTube openers, and web hero animations. Scrub every animation frame-by-frame via pure time-driven rendering (`renderAt(t)`), edit your headline and kicker live, toggle 16:9 / 9:16 / Transparent Alpha checkerboards, record 60fps WebM or crisp 2x PNG frames, and copy clean HTML+GSAP (HyperFrames-compatible) or Remotion TSX code.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Visual Generator](../../types/visual-asset.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Dark](../../styles/dark.md), [Editorial](../../styles/editorial.md), [Swiss](../../styles/swiss.md) |
| Effects | Text Animation, Generative / Canvas |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/kinetic-typography-titles-kit?case=bf142848-4abf-407e-9713-0d92bbdcd7ad&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/kinetic-typography-titles-kit/bf142848-4abf-407e-9713-0d92bbdcd7ad/shot_desktop.d2a9583850.webp" width="100%" alt="Kinetic Typography Titles Kit — TypeMotion — 16 Kinetic Title Openers, built by Claude Opus 5.6 in Cursor"></a><br>
<b>TypeMotion — 16 Kinetic Title Openers</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Cursor · <a href="https://vibefather.ai/templates/kinetic-typography-titles-kit?case=bf142848-4abf-407e-9713-0d92bbdcd7ad&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add kinetic-typography-titles-kit` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a kinetic typography titles kit website template with AI?
Copy the prompt from this page or run npx vibefather add kinetic-typography-titles-kit, replace [STUDIO_NAME], [HEADLINE_TEXT] and [KICKER_TEXT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Kinetic Typography Titles Kit website template demo?
The TypeMotion — 16 Kinetic Title Openers case was built by Claude Opus 5.6 in Cursor. Each build used the published prompt with nothing added.

### What tech stack and pages does the Kinetic Typography Titles Kit website template use?
Kinetic Typography Titles Kit is a single-page website template tailored for product launches and showcasing work, built with React, Tailwind CSS and Typescript and text animation and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Kinetic Typography Titles Kit website template for a client or a business?
The Kinetic Typography Titles Kit website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Kinetic Typography Titles Kit website template work on mobile?
Yes. Every Kinetic Typography Titles Kit build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Kinetic Typography Titles Kit on VibeFather](https://vibefather.ai/templates/kinetic-typography-titles-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
