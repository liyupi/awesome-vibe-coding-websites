# 3D Times Square Ball Drop Cinema <sup>PRO</sup>

> Three.js 3D crystal ball drop countdown with custom skyscraper LED billboards, confetti, Web Audio, and export.

<a href="https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-times-square-ball-drop-cinema/779b17a4-94c2-4b30-b97e-07d4d05b23b4/webp.99e937f4b9.webp" width="100%" alt="3D Times Square Ball Drop Cinema — 3D Crystal Ball Drop New Year Countdown built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

3D Times Square Ball Drop Cinema turns a full-viewport WebGL canvas into an atmospheric metropolitan New Year celebration. Towering Art-Deco and glass-curtain skyscrapers frame a dramatic central broadcast spire crowned by a multi-faceted geodesic crystal ball bathed in obsidian night air, champagne gold specular glow, warm amber candlelight, and festive vermilion marquee accents. A live countdown dynamically calculates the remaining time until the next midnight New Year transition using the visitor's local clock, while a prominent Rehearse Midnight button triggers a complete ten-second descent sequence on demand with strobe chase rings, radial bloom burst, soaring rooftop fireworks, and swirling instanced gold and crimson confetti. Visitors can personalize the towering skyscraper LED billboards with any personal wish, celebration toast, or company greeting, generate a shareable hash URL that opens straight to their custom message, switch across four damped cinematic camera angles, toggle a zero-dependency Web Audio soundscape featuring countdown chimes, crowd swell, champagne cork pop, and pyrotechnics, and export either a 60fps WebM cinema clip or a high-resolution 2x PNG commemorative poster entirely in the browser. Built with React, Vite, TypeScript, Tailwind CSS, and modular Three.js post-processing, all brand labels, preset wishes, camera cues, and marquee lines live in a single content file for rapid customization across personal greetings, agency client cards, or live event countdown screens.

| | |
|---|---|
| Category | [More Landing Pages](../../categories/landing.md) |
| Site type | [Interactive](../../types/interactive.md) |
| Style | [Cinematic](../../styles/cinematic.md), [Dark](../../styles/dark.md), [Luxury](../../styles/luxury.md) |
| Effects | 3D / WebGL, Tactile Sound, Generative / Canvas |
| Stack | React 18 + Vite 5 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?case=779b17a4-94c2-4b30-b97e-07d4d05b23b4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-times-square-ball-drop-cinema/779b17a4-94c2-4b30-b97e-07d4d05b23b4/shot_desktop.855e25713e.webp" width="100%" alt="3D Times Square Ball Drop Cinema — Solis Architecture Toast, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Solis Architecture Toast</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?case=779b17a4-94c2-4b30-b97e-07d4d05b23b4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?case=40e412c4-7c28-422c-a6ca-b82d28bfd14e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-times-square-ball-drop-cinema/40e412c4-7c28-422c-a6ca-b82d28bfd14e/shot_desktop.3e1ae4288e.webp" width="100%" alt="3D Times Square Ball Drop Cinema — Aurelia Plaza Gala, built by GPT-6.3 Astra in Codex"></a><br>
<b>Aurelia Plaza Gala</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?case=40e412c4-7c28-422c-a6ca-b82d28bfd14e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Venue or celebration house name | Aurelia Plaza |
| `[EDITION_LABEL]` | Evergreen edition badge | New Year Edition |
| `[WISH_HEADLINE]` | Default hero billboard headline | Happy New Year |
| `[WISH_MESSAGE]` | Default personal or company wish copy | To bold horizons, midnight brilliance, and every dream ahead. |
| `[WISH_SENDER]` | Default signature or host line | From Atelier Meridian |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A hotel or venue hosting a gala: set BRAND to the property name, EDITION_LABEL to the event name and WISH_HEADLINE to the evening's toast, then share the hash link with guests.
- A creative studio sending client greetings: put the studio in WISH_SENDER, write a short WISH_MESSAGE for each client, and export the 2x PNG poster as the card.
- An event producer running a live midnight countdown: keep the default billboard copy, set BRAND to the event, and project the scene full-screen with sound toggled on.
- A marketer building a campaign landing moment: set WISH_MESSAGE to the campaign line, record the WebM clip from the Rehearse Midnight sequence and post it.

## FAQ

### Can visitors put their own message on the skyscraper billboards and share the link?
Yes. The 3D Times Square Ball Drop Cinema includes a Wish Studio where any visitor can type a personal wish or company greeting, and the scene generates a shareable hash URL that opens straight to that custom message on the central LED jumbotron and flanking billboards. The default content lives in the WISH_HEADLINE, WISH_MESSAGE and WISH_SENDER variables, so you set the starting text before anyone edits it.

### How does the countdown know when midnight is, and does it need a backend?
The 3D Times Square Ball Drop Cinema calculates the remaining time until the next midnight New Year transition using the visitor's local clock, with no hardcoded calendar year or date string anywhere in the scene, billboards or exported poster. Everything runs in the browser from static files, so there is no backend, no server code and no external API to keep running.

### Can I export a video or a poster image from the ball drop scene?
The 3D Times Square Ball Drop Cinema exports a 60fps WebM cinema clip and a high-resolution 2x PNG commemorative poster entirely in the browser, with no upload step. The poster carries your BRAND name and signature line, and the Rehearse Midnight button triggers the full ten-second descent with strobe rings, bloom burst, rooftop fireworks and gold and crimson confetti so you can capture the sequence on demand.

### What does the sound in the ball drop cinema include, and can I turn it off?
The 3D Times Square Ball Drop Cinema synthesizes its soundscape with Web Audio and no audio files: countdown chimes, a crowd swell, a champagne cork pop and pyrotechnics. A toggle lets each visitor switch the sound on or off, so the scene stays silent until someone asks for it, which suits a full-screen countdown displayed in a public space.

### Is the 3D Times Square Ball Drop Cinema usable for a client campaign or a paid event?
The 3D Times Square Ball Drop Cinema is a Pro template, so commercial and client use is covered. The brief, stack and variables are public, the full prompt and the demo source code come with Pro membership, and the CLI command npx vibefather add 3d-times-square-ball-drop-cinema pulls the template into your project. Free templates on VibeFather are for personal, non-commercial use only.

### How do I build a 3D times square ball drop cinema website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-times-square-ball-drop-cinema, replace [BRAND], [EDITION_LABEL], [WISH_HEADLINE] and [WISH_MESSAGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Times Square Ball Drop Cinema website template demo?
The Solis Architecture Toast case was built by Claude Opus 5.6 in Claude Code; the Aurelia Plaza Gala case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Times Square Ball Drop Cinema website template use?
3D Times Square Ball Drop Cinema is a single-page website template tailored for holidays & gifts and fun & play, built with React, Tailwind CSS and Three.js and 3d / webgl, tactile sound and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Times Square Ball Drop Cinema website template free to use?
3D Times Square Ball Drop Cinema is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Times Square Ball Drop Cinema website template work on mobile?
Yes. Every 3D Times Square Ball Drop Cinema build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More More Landing Pages](../../categories/landing.md) · [3D Times Square Ball Drop Cinema on VibeFather](https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
